

# Amazon MQ for ActiveMQ Throughput benchmarks

 Benchmarking can help you choose the correct instance type and size for your workload messaging requirements. Scenarios for benchmarking include: 
+  **Cluster Stability**: understanding how stable your cluster is during increasing, fluctuating, and stable load types. 
+  **Defining performance limits**: approximating the maximum performance and throughput capabilities (i.e. cluster limits) of your cluster to help better scale your broker nodes when the number of messages published to your broker increases. 
+  **Optimal architecture and parameters**: determining the most suitable architecture/parameters for your clusters, such as the number of destinations, persistent mode, message size, etc. 

 Amazon MQ provides benchmarking figures for the different instance types and sizes available for Amazon MQ for ActiveMQ. 

 Amazon MQ uses the [ActiveMQ Maven 2 Performance Test](https://activemq.apache.org/activemq-performance-module-users-manual) to calculate benchmarks. Amazon MQ tests with an active/stanby deployment broker with an EFS volume as a storage type. The results are from a performance test conducted on a ECS cluster with a Fargate deployment which consists of a configuration of 4vCPUs and 16 GiBs of memory (equivalent to an EC2 m5.xlarge instance). Concurrent Store And Dispatch Queues (CSAD) are set to true for all tests performed. The duration for each test conducted is 5 minutes. 

**Note**  
 When run in your own environment, results may differ by 3-6%. 

 The following tables provide performance and throughput benchmarks for Amazon MQ supported instance types to help you choose the correct instance sizes for your messaging workload. 

**Topics**
+ [`mq.m4.large`](#amazon-mq-broker-instance-mq.m4.large)
+ [`mq.m5.large`](#amazon-mq-broker-instance-mq.m5.large)
+ [`mq.m5.xlarge`](#amazon-mq-broker-instance-mq.m5.xlarge)
+ [`mq.m5.2xlarge`](#amazon-mq-broker-instance-mq.m5.2xlarge)
+ [`mq.m5.4xlarge`](#amazon-mq-broker-instance-mq.m5.4xlarge)

## `mq.m4.large`
<a name="amazon-mq-broker-instance-mq.m4.large"></a>

Configuration options:
+ **Broker Instance - **`mq.m4.large`
+ **Persistent - **`TRUE`
+ **Client - **`m5.xlarge`
+ **CSAD - **`TRUE`
+ **Protocol - **Openwire


<table>
<thead>
  <tr><th colspan="2"></th><th colspan="3">Producers/Consumers</th></tr>
  <tr><th>Message size</th><th>Metrics</th><th>25</th><th>50</th><th>100</th></tr>
</thead>
<tbody>
  <tr><td rowspan="2">1KB</td><th>TPS</th><td>1849</td><td>3335</td><td>4665</td></tr>
  <tr><th>CPU%</th><td>29%</td><td>37%</td><td>47%</td></tr>
  <tr><td rowspan="2">5KB</td><th>TPS</th><td>1672</td><td>2561</td><td>2970</td></tr>
  <tr><th>CPU%</th><td>33%</td><td>47%</td><td>76%</td></tr>
  <tr><td rowspan="2">10KB</td><th>TPS</th><td>1586</td><td>1670</td><td>2268</td></tr>
  <tr><th>CPU%</th><td>44%</td><td>87%</td><td>89%</td></tr>
</tbody>
</table>


## `mq.m5.large`
<a name="amazon-mq-broker-instance-mq.m5.large"></a>

Configuration options:
+ **Broker Instance - **`mq.m5.large`
+ **Persistent - **`TRUE`
+ **Client - **`m5.xlarge`
+ **CSAD - **`TRUE`
+ **Protocol - **Openwire


<table>
<thead>
  <tr><th colspan="2"></th><th colspan="3">Producers/Consumers</th></tr>
  <tr><th>Message size</th><th>Metrics</th><th>25</th><th>50</th><th>100</th></tr>
</thead>
<tbody>
  <tr><td rowspan="2">1KB</td><th>TPS</th><td>2247</td><td>4041</td><td>7566</td></tr>
  <tr><th>CPU%</th><td>26%</td><td>32%</td><td>48%</td></tr>
  <tr><td rowspan="2">5KB</td><th>TPS</th><td>1636</td><td>3205</td><td>4443</td></tr>
  <tr><th>CPU%</th><td>37%</td><td>63%</td><td>58%</td></tr>
  <tr><td rowspan="2">10KB</td><th>TPS</th><td>1668</td><td>3104</td><td>3227</td></tr>
  <tr><th>CPU%</th><td>40%</td><td>53%</td><td>86%</td></tr>
</tbody>
</table>


## `mq.m5.xlarge`
<a name="amazon-mq-broker-instance-mq.m5.xlarge"></a>

Configuration options:
+ **Broker Instance - **`mq.m5.xlarge`
+ **Persistent - **`TRUE`
+ **Client - **`m5.xlarge`
+ **CSAD - **`TRUE`
+ **Protocol - **Openwire


<table>
<thead>
  <tr><th colspan="2"></th><th colspan="3">Producers/Consumers</th></tr>
  <tr><th>Message size</th><th>Metrics</th><th>25</th><th>50</th><th>100</th></tr>
</thead>
<tbody>
  <tr><td rowspan="2">1KB</td><th>TPS</th><td>2255</td><td>3932</td><td>7453</td></tr>
  <tr><th>CPU%</th><td>28%</td><td>32%</td><td>54%</td></tr>
  <tr><td rowspan="2">5KB</td><th>TPS</th><td>1766</td><td>3495</td><td>6215</td></tr>
  <tr><th>CPU%</th><td>29%</td><td>51%</td><td>82%</td></tr>
  <tr><td rowspan="2">10KB</td><th>TPS</th><td>1641</td><td>3240</td><td>5613</td></tr>
  <tr><th>CPU%</th><td>36%</td><td>61%</td><td>89%</td></tr>
</tbody>
</table>


## `mq.m5.2xlarge`
<a name="amazon-mq-broker-instance-mq.m5.2xlarge"></a>

Configuration options:
+ **Broker Instance - **`mq.m5.2xlarge`
+ **Persistent - **`TRUE`
+ **Client - **`m5.xlarge`
+ **CSAD - **`TRUE`
+ **Protocol - **Openwire


<table>
<thead>
  <tr><th colspan="2"></th><th colspan="3">Producers/Consumers</th></tr>
  <tr><th>Message size</th><th>Metrics</th><th>25</th><th>50</th><th>100</th></tr>
</thead>
<tbody>
  <tr><td rowspan="2">1KB</td><th>TPS</th><td>2025</td><td>4089</td><td>8093</td></tr>
  <tr><th>CPU%</th><td>12%</td><td>18%</td><td>35%</td></tr>
  <tr><td rowspan="2">5KB</td><th>TPS</th><td>1865</td><td>3736</td><td>6845</td></tr>
  <tr><th>CPU%</th><td>15%</td><td>27%</td><td>54%</td></tr>
  <tr><td rowspan="2">10KB</td><th>TPS</th><td>1747</td><td>3511</td><td>7057</td></tr>
  <tr><th>CPU%</th><td>18%</td><td>36%</td><td>67%</td></tr>
</tbody>
</table>


## `mq.m5.4xlarge`
<a name="amazon-mq-broker-instance-mq.m5.4xlarge"></a>

Configuration options:
+ **Broker Instance - **`mq.m5.4xlarge`
+ **Persistent - **`TRUE`
+ **Client - **`m5.xlarge`
+ **CSAD - **`TRUE`
+ **Protocol - **Openwire


<table>
<thead>
  <tr><th colspan="2"></th><th colspan="3">Producers/Consumers</th></tr>
  <tr><th>Message size</th><th>Metrics</th><th>25</th><th>50</th><th>100</th></tr>
</thead>
<tbody>
  <tr><td rowspan="2">1KB</td><th>TPS</th><td>2094</td><td>4055</td><td>8153</td></tr>
  <tr><th>CPU%</th><td>6%</td><td>9%</td><td>17%</td></tr>
  <tr><td rowspan="2">5KB</td><th>TPS</th><td>1742</td><td>3586</td><td>7158</td></tr>
  <tr><th>CPU%</th><td>7%</td><td>13%</td><td>25%</td></tr>
  <tr><td rowspan="2">10KB</td><th>TPS</th><td>1733</td><td>3288</td><td>6671</td></tr>
  <tr><th>CPU%</th><td>9%</td><td>16%</td><td>31%</td></tr>
</tbody>
</table>
