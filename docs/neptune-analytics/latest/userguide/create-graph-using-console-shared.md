

# Which settings apply to both graph types?

The following settings appear on the **Create graph** page for both provisioned graphs and graph sessions.

**Network and security**  
Select **Allow from public** to create a public endpoint that is reachable over the internet. Otherwise, choose a private endpoint in a VPC. A private endpoint requires additional permissions, as described in [Create an empty Neptune graph](gettingStarted-creating-a-graph.md).

**Customize encryption settings**  
Select this option to encrypt your data with your own AWS KMS key, and then choose the key.

**Vector search settings**  
To create a vector index, choose **Use vector dimension**, and then enter the number of dimensions. For details, see [Vector indexing](vector-index.md).

**Deletion protection**  
Deletion protection is turned on by default. To turn it off, under **Advanced settings**, select **Turn off deletion protection**.

**Tags**  
Enter key and value pairs to tag the graph.