

# Creating a new Neptune Analytics graph using the AWS Management Console

To create a graph in the Neptune console, you first choose the graph type. The graph type determines which settings appear next on the **Create graph** page.
+ **Provisioned graph**: dedicated compute that is always available. Choose a provisioned graph for steady workloads, large graphs, and predictable latency.
+ **Graph session**: Neptune Graph Sessions run compute only while the session is working and stop automatically when idle. Choose a graph session for intermittent or unpredictable usage.

Both graph types use the same Neptune Analytics engine and APIs. For help choosing, see [Graph types](gettingStarted-graph-types.md). For concepts and billing, see [How Neptune Graph Sessions work](graph-sessions.md).

**To choose a graph type**

1. Sign in to the AWS Management Console, and open the Amazon Neptune console at [https://console.aws.amazon.com/neptune/](https://console.aws.amazon.com/neptune/).

1. In the upper right corner of the console, choose the AWS Region where you want to create the graph.

1. In the navigation pane, under **Analytics**, choose **Graphs**.

1. Choose **Create graph**.

1. Under **Graph type**, choose **Provisioned graph** or **Graph session**.

Next, complete the procedure for the graph type that you chose.

**Note**  
To load a large dataset (about 50 GiB or larger) when you create a provisioned graph, first [create an IAM role](bulk-import-create-from-neptune.md#iam-create-role-export-neptune-analytics). The role must grant permissions to load the dataset from its location.

**To create a provisioned graph**

1. For **Graph name**, enter a name for the graph.

1. Under **Data source**, choose one of the following options.
   + Choose **Empty graph**. Then, for **Provisioned memory**, choose the number of memory-optimized Neptune Capacity Units (m-NCUs). Each m-NCU has about 1 GiB of memory with matching compute and networking. For available values, see the [Neptune Analytics pricing page](https://aws.amazon.com/neptune/pricing/).
   + Choose **Import from an existing source** to bulk load data when the graph is created. For details, see [Bulk import](bulk-import.md).

     1. For the source type, choose **Amazon S3** or **Neptune DB cluster snapshot**.

     1. For Amazon S3, enter the folder URL in **Resource URI**. The path must end in a slash, not a file name. For a snapshot, select a manual DB snapshot.

     1. For **Load role ARN**, select the IAM role that grants permissions for the import. For instructions, see [Create an IAM role with permissions to export from Neptune to Neptune Analytics](bulk-import-create-from-neptune.md#iam-create-role-export-neptune-analytics).

     1. Enter the minimum and maximum m-NCUs, or keep the defaults (128 m-NCUs). Neptune Analytics estimates the capacity that the data needs within this range.

1. Under **Availability settings**, choose the number of failover replicas. The default is one. To choose zero to two replicas, select **Use custom number of replicas**.
**Important**  
Each replica adds charges equal to the m-NCUs of the graph.

1. Configure the settings that apply to both graph types. For descriptions, see [Which settings apply to both graph types?](create-graph-using-console-shared.md).

1. Choose **Create graph**.

**To create a graph session**

1. For **Graph name**, enter a name for the session.

1. For **Starting size**, choose **4 s-NCU** or **8 s-NCU**. The starting size is the minimum that you're billed for while the session runs. Memory grows above it when needed, and CPU bursts at no extra charge. The 4 s-NCU size starts at 1 vCPU and the 8 s-NCU size starts at 2 vCPU.
**Note**  
The starting size doesn't change automatically. If the session reaches the burst limit for its starting size, the session is throttled. To change the starting size later, modify the graph.

1. Under **Data source**, choose **Empty graph**. After the session is created, load data with batch load.

1. Configure the settings that apply to both graph types. For descriptions, see [Which settings apply to both graph types?](create-graph-using-console-shared.md).

1. Choose **Create graph**.

A graph session stops automatically after 15 minutes with no traffic. The session resumes in under 20 seconds after it receives a query, and graph data, vector indexes, and configuration are retained. Creating a session takes about 30 seconds.

Graph session billing has two parts. Compute, in s-NCU-hours, is charged per second only while the session is running, for the memory used and never below the starting size. Storage, per GB-month with a 1 GB minimum, is charged while the session is running or stopped. For current prices, see the [Neptune Analytics pricing page](https://aws.amazon.com/neptune/pricing/).